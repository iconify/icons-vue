<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wj_h0s3-o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wj_h0s3-o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:inbox-line" /></template>
