<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jx0p4fbya.css';
import '../../css/r/rgxg_pbzj.css';
import '../../css/y/yiytd_sbn.css';
import '../../css/k/kx4eibc-x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="rgxg_pbzj"/><path class="yiytd_sbn"/><path class="kx4eibc-x"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:shield-user" /></template>
