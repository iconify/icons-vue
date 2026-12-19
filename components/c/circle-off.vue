<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xnt2rbcym.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xnt2rbcym"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-off" /></template>
