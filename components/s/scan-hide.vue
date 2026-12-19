<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jibkd-zay.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jibkd-zay"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:scan-hide" /></template>
