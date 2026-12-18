<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jx0p4fbya.css';
import '../../css/w/w9f_ayb1k.css';
import '../../css/n/nnr-p6bue.css';
import '../../css/z/ztpb30a5y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="w9f_ayb1k"/><path class="nnr-p6bue"/><path class="ztpb30a5y"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:inbox-star" /></template>
