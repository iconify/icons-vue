<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o5ptut1ds.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o5ptut1ds"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:mask-sad" /></template>
