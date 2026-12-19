<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n-8l0sb-d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n-8l0sb-d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:versus" /></template>
