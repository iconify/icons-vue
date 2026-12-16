<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/frv_ezxye.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="frv_ezxye"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:shield-ban-gloss" /></template>
