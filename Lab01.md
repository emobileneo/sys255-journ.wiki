# Setting up the windows vm

Setting up the windows VM was pretty simple.
To change the name you would first go to search and type name --> click on view computer name --> Change name --> save
To then add an user I right clicked windows logo --> Comptuer management --> users --> add users --> groups --> add user administrator to group

Setting up the network was abit more tricky where missing the first class I didn't know the ip assignments were meant for pfsense and not the computer. I also messed up which led me to not getting internet so I reset the computer
<img width="261" height="293" alt="horizon-client_u6LtR5ezwF" src="https://github.com/user-attachments/assets/261e75bd-5f4f-44b1-aeb7-42a447673b6c" />

I eventually figured out the correct IP address to assign and the picture below is the network configuration

<img width="772" height="898" alt="Screenshot 2026-09-07 145135" src="https://github.com/user-attachments/assets/0b6d14a6-11f1-493c-89aa-90644b7b2d03" />





# Setting up pf sense

For the most part everything went fine. I first didn't have the vms and had to email champ support, after emailing champ support I didn't have an LAN which then took another day for me to make it.

The only tricky part was assign the WAN address because when I first tried I did it with an WAN that wasn't assigned to anyone and that didn't work, I think tried with the computers which also didn't work. Finally I caved with trying different solutions and used someone else WAN which finally let me ping Champlain and also let my windows computer connect.

I have both LAN configurations configured, one for my windows machine and another to the classes LAN with each having respective mac addresses 