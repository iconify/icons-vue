<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tqf_h9sqv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tqf_h9sqv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:fan-2" /></template>
