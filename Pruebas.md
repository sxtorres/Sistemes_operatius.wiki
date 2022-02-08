function qfield

%DEFINICIO PROGRAMA

%El programa calcula les components "i" i "j" del camp electric i del camp gravitatori, el valor del modul del camp, les components de la força electrica o gravitatoria, el seu modul, l'energia potencial i el potencial d'un sistema compost per "n" masses o carregues. Tambe representa al pla la situacio de les carregues o masses.
%A partir d'una pregunta inicial sobre si vols treballar amb camp electric o gravitatori, et demana la carrega o massa problema (punt on s'avaluaran els camps i les forçes, per aixo em afegit a la pregunta "si vols calcular camp i/o voltatge, no incloguis aquest punt al posterior recompte i dona-li de valor 1 C") i el punt i,j on es troba.
%Llavors, et pregunta la quantitat de carregues o masses (segons el que hagis triat) i una vegada donada, et pregunta el valor de la carrega o massa i les seves posicions i,j tantes vegades com carregues o masses hagis demanat.
%Finalment, et dona els valors abans mencionats i representa el grafic.

%INDICACIONS IMPORTANTS

%Com que els objectius principals eren calcular E,g,Fe,Fg,V i Ep les expressions de les qual son:

%E=k*[(Q1*r1*R^-3)+(Q2*r2*R2^-3)+(Q3*r3*R3^-3)+...+(Qn*rn*Rn^-3)
%Fe=Q*E
%g=-G*[(M1*r1*R^-3)+(M2*r2*R2^-3)+(M3*r3*R3^-3)+...+(Mn*rn*Rn^-3)
%Fg=M*g
%Ve=k*[(Q1*R^-1)+(Q2*R2^-1)+(Q3*R3^-1)+...+(Qn*Rn^-1)
%Vg=-G*[(M1*R^-1)+(M2*R2^-1)+(M3*R3^-1)+...+(Mn*Rn^-1)
%Epe=Q*Ve
%Epg=M*Vg
%En enfrontar-nos al problema de n carregues/masses. Convertim aquestes expressions que treballen en vectors o escalars, en equacions matricials, fent una s`erie de transformacions als valors que emmagatzemem a les matrius.


%EXEMPLE

%Situada una carga problema en el punt (1,1) i tres cargues donades: Q1 de 1C en el punt (0,0), Q2 de 2 C en el punt (1,0) i Q3 de 3C en el punt (1,1), troba el modul del camp, les components de la força electrica, el seu modul, l'energia potencial i el potencial.
%RESOLUCIO Matlab

%En quin camp volds treballar? (Fica 1 si vols electric, o fica 2 si vols gravitatori)1
%a =
%     1
%Quin es el valor de la Carrega problema "Qp"?(si vols calcular camp i/o voltatge, no incloguis aquest punt al recompte i dona-li de valor 1 C)1
%Qp =
%     1
%Quina es la posicio "i" de la Carrega problema?1
%xp =
%     1
%Quina es la posicio "j" de la Carrega problema?1
%yp =
%     1
%pq =
%     1     1
%Quantes carregues vols?3
%n =
%     3
%Valor de la carrega?1
%B =
%     1
%Punt i?0
%L =
%     0
%Punt j?0
%D =
%     0
%b =
%     1
%l =
%     0
%d =
%     0
%Valor de la carrega?2
%B =
%     2
%Punt i?1
%L =
%     1
%Punt j?0
%D =
%     0
%b =
%     1
%     2
%l =
%     0
%     1
%d =
%     0
%     0
%Valor de la carrega?3
%B =
%     3
%Punt i?0
%L =
%     0
%Punt j?1
%D =
%     1
%b =
%     1
%     2
%     3
%l =
%     0
%     1
%     0
%d =
%     0
%     0
%     1
%Eitotal =
%  3.0182e+010
%i N/C
%Ejtotal =
%  2.1182e+010
%j N/C
%Emodul =
%  3.6873e+010
%N/C
%Feitotal =
%  3.0182e+010
%i N
%Fejtotal =
%  2.1182e+010
%j N
%Femodul =
%  3.6873e+010
%N
%Potenetotal =
%    5.7071
%V
%Epe =
%    5.7071
%J
%k=9*10^9;
%G=667*10^(-13);

%BIBLIOGRAFIA

%Stephen Wolfram, The Mathematica Book, 3r ed.
%Wolfram Media/Cambridge University Press, 1996)

%Desmond J. Higham, Matlab guide,
%(SIAM, 2000)

%C. Pozrikidis, Introduction to finite and spectral element methods using matlab
%(Chapman & Hall/CRC,2005)

%Karl E Lonngren, Electromagnetics with Matlab,
%(Cambridge International Science Publishing, 1997)

%Cesar Perez, Matlab a traves de ejemplos, 1a ed.
%(Garceta grupo editorial, 2011)

%Entre altres recursos web per aprendre a utilizar if, while, for i altres operacions matricials.

a=input('En quin camp volds treballar? (Fica 1 si vols electric, o fica 2 si vols gravitatori)')

k=9*10^9;
G=667*10^(-13);

if a==1
c=k;


Qp=input('Quin es el valor de la Carrega problema "Qp"?(si vols calcular camp i/o voltatge, no incloguis aquest punt al recompte i dona-li de valor 1 C)')
xp=input('Quina es la posicio "i" de la Carrega problema?')
yp=input('Quina es la posicio "j" de la Carrega problema?')
pq=[xp,yp]



n= input('Quantes carregues vols?')
while n<=0
n= input('Quantes carregues vols?')
end

b=[]; 
l=[];
d=[];


for i=1:n


B=input('Valor de la carrega?')
L=input('Punt i?')
D=input('Punt j?')

b= [b;B]
l= [l;L]
d= [d;D]

p=[l d];
end


PQ=ones(n,1)*pq;


V=PQ-p;


Vi=(V(:,1)).^2;

Vio=(V(:,1));


Vj=(V(:,2)).^2;

Vjo=(V(:,2));

Vmodul=((Vi+Vj).^(1/2)).^(-3);


Vmodulpotene=((Vi+Vj).^(1/2)).^(-1);


Eiparcial=b'.*Vio'.*Vmodul';


Ejparcial=b'.*Vjo'.*Vmodul';


Eiparcialescalar=sum(Eiparcial);


Ejparcialescalar=sum(Ejparcial);


Eitotal=c*Eiparcialescalar 
disp('i N/C')


Ejtotal=c*Ejparcialescalar 
disp('j N/C')


Emodul=(Eitotal^2+Ejtotal^2)^(1/2)
disp('N/C')


Feitotal=Qp*Eitotal
disp('i N')


Fejtotal=Qp*Ejtotal
disp('j N')


Femodul=(Feitotal^2+Fejtotal^2)^(1/2)
disp('N')


Poteneparcial= b'.*Vmodulpotene';


Potenetotal=sum(Poteneparcial)
disp('V')


Epe=Qp*Potenetotal
disp('J')






plot(l,d,'o')
title('Cargues (Coulombs)')
xlabel('Posicio x')
ylabel('Posicio y')
text(l,d,num2str(b))





elseif a==2

c=(-1)*G;




Mp=input('Quin es el valor de la Massa problema "Mp"?(si vols calcular camp i/o potencial, no inclueguis aquest punt al recompte i dona-li de valor 1 kg)')
while Mp<=0
Mp=input('Quin es el valor de la Massa problema "Mp"?(si vols calcular camp i/o potencial, no inclueguis aquest punt al recompte i dona-li de valor 1 kg)');
end 
xp=input('Quina es la posicio "i" de la Massa problema?')
yp=input('Quina es la posicio "j" de la Massa problema?')
pq=[xp,yp]




n= input('Quantes masses vols?')
while n<=0
n= input('Quantes masses vols?')
end

b=[];
l=[];
d=[];




for i=1:n





B=input('Valor de la massa?')
while B<=0
B=input('Valor de la massa?')
end

L=input('Punt i?')
D=input('Punt j?')

b= [b;B]
l= [l;L]
d= [d;D]

p=[l d];

end


PQ=ones(n,1)*pq;


V=PQ-p;


Vi=(V(:,1)).^2;
Vio=(V(:,1));

Vj=(V(:,2)).^2;
Vjo=(V(:,2));

Vmodul=((Vi+Vj).^(1/2)).^(-3);


Vmodulpoteng=((Vi+Vj).^(1/2)).^(-1);


giparcial=b'.*Vio'.*Vmodul';


gjparcial=b'.*Vjo'.*Vmodul';


giparcialescalar=sum(giparcial);


gjparcialescalar=sum(gjparcial);


gitotal=c*giparcialescalar 
disp('i N/kg')


gjtotal=c*gjparcialescalar 
disp('j N/kg')


gmodul=(gitotal^2+gjtotal^2)^(1/2)
disp('N/kg')


Fgitotal=Mp*gitotal
disp('i N')


Fgjtotal=Mp*gjtotal
disp('j N')


Fgmodul=(Fgitotal^2+Fgjtotal^2)^(1/2)
disp('N')


Potengparcial= b'.*Vmodulpoteng';


Potengtotal=sum(Potengparcial)
disp('J/kg')


Epg=Mp*Potengtotal
disp('J')


plot(l,d,'x')
title('Masses (Kilograms)')
xlabel('Posicio x')
ylabel('Posicio y')
text(l,d,num2str(b))


else a=input('En quin camp volds treballar? (Fica 1 si vols electric, o fica 2 si vols gravitatori')

end


***
* 