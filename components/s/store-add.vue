<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/sg1_3rx6q.css';
import '../../css/b/bmoq_bc5i.css';
import '../../css/n/nvsog6x0g.css';
import '../../css/l/lg82ldb2m.css';
import '../../css/k/kxxhb0bfp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="sg1_3rx6q"/><path class="bmoq_bc5i"/><path class="nvsog6x0g"/><path class="lg82ldb2m"/><path class="kxxhb0bfp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:store-add" /></template>
