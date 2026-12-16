<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sv7ay2bxn.css';
import '../../css/w/w4zb67b8c.css';
import '../../css/y/yh_-lubta.css';
import '../../css/g/g4dcm3bui.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="w4zb67b8c wm-shadow"/><path class="wm-shadow yh_-lubta"/><path class="g4dcm3bui"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-brutal:trending-up-down" /></template>
