<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ohv_7d_ww.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ohv_7d_ww"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:avatar-woman" /></template>
