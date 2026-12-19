<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/si0sv6krz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="si0sv6krz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:server-3" /></template>
