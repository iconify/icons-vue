<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/xcgp05vap.css';
import '../../css/e/eayfb4bri.css';
import '../../css/g/gqs-sg3qd.css';
import '../../css/g/gxdr6gb_o.css';
import '../../css/w/wiy6bcmgs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="xcgp05vap"/><circle class="eayfb4bri"/><circle class="gqs-sg3qd"/><line x1="7.5" x2="12.25" y1="5.25" y2="5.25"/><line x1="5.25" x2="5.25" y1="7.5" y2="12.25"/><circle class="gxdr6gb_o"/><line x1="18.6" x2="21" y1="18.6" y2="21"/><circle class="wiy6bcmgs"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:network-scan" /></template>
