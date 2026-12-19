<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c6g-vfdtp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c6g-vfdtp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:octagon-warning" /></template>
