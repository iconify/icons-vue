<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/bvkj9czsn.css';
import '../../css/z/zjih6ybdb.css';
import '../../css/x/xssu22y2f.css';
import '../../css/h/hflfh-v0e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bvkj9czsn"/><path class="zjih6ybdb"/><path class="xssu22y2f"/><path class="hflfh-v0e"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:blockchain" /></template>
