function input(tree,index)
{
	var to = { "name":"", "children":[]};
	if (c[Object.keys(c)[index]] != undefined)
	{
		if (Object.keys(c)[index] == "counting")
		{
			tree.name = "size";
			tree.size = c[Object.keys(c)[index]];
		}
		else 
		{
			tree.name = c[Object.keys(c)[index]];  //**********************
			if (!tree.hasOwnProperty("children"))
				tree.children =[];
			tree.children.push(to);
			var k = tree.children.length;//k;//find_index(tree,to.name)
			input(tree.children[k-1],index +1);
		}
	}
};
var d = [{"name":"LGF700L","Seq":"AFTER ACTION","Seq2":"EFS_SYNC","Seq3":"[FAIL","Seq4":"","counting":"1"},{"name":"LGF700L","Seq":"AUTO TEST","Seq2":"VFS TEST:LTE_LTE_BAND40_38700","Seq3":"","Seq4":"","counting":"9"}];
var data={};
var c = {};
d.forEach(function(k,i,v){
	//console.log(v);
	c = k;
	var index=0;
	input(data,index);
	});