<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ibbw7ob-n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ibbw7ob-n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:arrow-up-2-outline" /></template>
