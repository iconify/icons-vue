<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sv7ay2bxn.css';
import '../../css/y/y9wbbccfr.css';
import '../../css/s/ss3vv2bbs.css';
import '../../css/p/pt-8w_b_x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="wm-shadow y9wbbccfr"/><path class="ss3vv2bbs wm-shadow"/><path class="pt-8w_b_x"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-brutal:lasso" /></template>
