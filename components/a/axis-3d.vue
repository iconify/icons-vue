<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ihb-vmhtp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ihb-vmhtp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:axis-3d" /></template>
