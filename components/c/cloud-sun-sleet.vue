<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/b7cmv874r.css';
import '../../css/g/guee17bts.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="b7cmv874r"/><line x1="5.07" x2="4.36" y1="11.43" y2="12.14"/><line x1="3.75" x2="2.75" y1="8.25" y2="8.25"/><line x1="5.07" x2="4.36" y1="5.07" y2="4.36"/><line x1="8.25" x2="8.25" y1="3.75" y2="2.75"/><line x1="11.43" x2="12.14" y1="5.07" y2="4.36"/><line x1="13" x2="12" y1="18" y2="21"/><circle class="guee17bts"/><line x1="20.5" x2="19.5" y1="18" y2="21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cloud-sun-sleet" /></template>
