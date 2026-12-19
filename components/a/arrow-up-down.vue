<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hh7yzbb0a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hh7yzbb0a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-up-down" /></template>
