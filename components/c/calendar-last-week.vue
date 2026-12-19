<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/toi6iltpf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="toi6iltpf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:calendar-last-week" /></template>
