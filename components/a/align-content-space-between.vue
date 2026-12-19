<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/otx3q6_vy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="otx3q6_vy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:align-content-space-between" /></template>
