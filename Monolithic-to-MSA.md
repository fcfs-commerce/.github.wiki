# 🗣 개요
fcfs-commerce는 기존의 monolithic 프로젝트인 [commerce](https://github.com/puclpu/commerce) 
MSA로 변환 및 선착순 주문 처리을 더한 프로젝트이다. micro화 된 주문 서버를 수평으로 확장하고, Kafka를 적용하여 분산 처리가 가능하도록 하였다.

# ⚖️ Monolithic vs MSA
monolithic 프로젝트 commerce의 주문 요청과 MSA 프로젝트 fcfs-commerce의 주문 요청 부하 테스트를 통하여 성능을 비교해보았다.

<table>
  <thead>
    <tr>
      <th>Type</th>
      <th>Threads</th>
      <th>표본 수</th>
      <th>평균</th>
      <th>최소값</th>
      <th>최대값</th>
      <th>표준편차</th>
      <th>오류%</th>
      <th>처리량</th>
      <th>수신 KB/초</th>
      <th>전송 KB/초</th>
      <th>평균 바이트 수</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="2">monolithic</td>
      <td>100</td>
      <td>1000</td>
      <td>7</td>
      <td>4</td>
      <td>90</td>
      <td>4.87</td>
      <td>0.90%</td>
      <td>100.3/sec</td>
      <td>73.96</td>
      <td>60.71</td>
      <td>755.3</td>
    </tr>
    <tr>
      <td>1000</td>
      <td>10000</td>
      <td>1030</td>
      <td>12</td>
      <td>5040</td>
      <td>661.57</td>
      <td>77.43%</td>
      <td>447.7/sec</td>
      <td>272.20</td>
      <td>270.88</td>
      <td>623.0</td>
    </tr>
    <tr>
      <td rowspan="2">MSA 1</td>
      <td>100</td>
      <td>1000</td>
      <td>6</td>
      <td>2</td>
      <td>64</td>
      <td>5.64</td>
      <td>0.00%</td>
      <td>100.4/sec</td>
      <td>49.08</td>
      <td>58.32</td>
      <td>500.7</td>
    </tr>
    <tr>
      <td>1000</td>
      <td>10000</td>
      <td>339</td>
      <td>3</td>
      <td>1276</td>
      <td>203.25</td>
      <td>0.00%</td>
      <td>806.8/sec</td>
      <td>393.93</td>
      <td>468.78</td>
      <td>500.0</td>
    </tr>
    <tr>
      <td rowspan="2">MSA 2</td>
      <td>100</td>
      <td>1000</td>
      <td>6</td>
      <td>2</td>
      <td>192</td>
      <td>8.92</td>
      <td>0.00%</td>
      <td>100.6/sec</td>
      <td>49.21</td>
      <td>58.46</td>
      <td>500.9</td>
    </tr>
    <tr>
      <td>1000</td>
      <td>10000</td>
      <td>270</td>
      <td>5</td>
      <td>1035</td>
      <td>142.50</td>
      <td>0.00%</td>
      <td>824.2/sec</td>
      <td>402.44</td>
      <td>478.90</td>
      <td>500.0</td>
    </tr>
  </tbody>
</table>


🔍 Ramp-up = 10, Loop-count = 10으로 동일

🔍 MSA 1, 2는 주문 서버 개수

# 🔦 분석
**💡 monolithic 표본 증가에 따른 오류 발생 수 증가**
- 표본 수 1000으로 요청이 적을 땐, 오류 %가 0.90%였지만, 표본 수가 10000이 되면 77.43%로 급격히 요청 실패 확률이 증가

**💡 monolithic to MSA**
- 처리량 증가 : Threads 수가 1000일 때, monolithic은 444.7/sec였지만, MSA의 경우 각각 806.8/sec(MSA1), 824.2/sec(MSA2)으로 처리량이 2배 가까이 증가
- 응답 시간 개선 : Threads 수가 1000일 때, monolithic은 1030ms였지만, MSA의 경우 각각 339ms(MSA1), 270ms(MSA2)로 응답 시간이 개선
- 오류% 감소 : MSA 환경에서는 Threads 수가 증가하여도 오류%를 0.00%를 유지하며 안정적으로 동작

**💡 Kafka를 통한 분산 처리**
- 시스템 안정성 및 성능 개선 : 주문 서버가 1개일 때와 2개일 때 성능 차이가 미미하지만, 처리량과 응답 시간이 조금 더 개선된 것을 확인
