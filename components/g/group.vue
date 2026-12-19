<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g40926bqi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g40926bqi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:group" /></template>
