<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l7i61kbsx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l7i61kbsx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:calendar-2" /></template>
