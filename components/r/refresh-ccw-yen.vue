<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vu-l_mqpf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vu-l_mqpf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:refresh-ccw-yen" /></template>
