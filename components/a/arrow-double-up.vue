<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ajfr_kblj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ajfr_kblj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-double-up" /></template>
