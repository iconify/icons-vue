<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/ml-xu4zns.css';
import '../../css/h/hgcn8iygo.css';
import '../../css/h/h7wqe9wcf.css';
import '../../css/z/zy4ckpb6c.css';
import '../../css/s/smrqubc4e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ml-xu4zns"/><path class="hgcn8iygo"/><path class="h7wqe9wcf"/><path class="zy4ckpb6c"/><path class="smrqubc4e"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:money-blocked" /></template>
