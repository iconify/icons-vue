<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vlqrekh-c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vlqrekh-c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:calendar-pencil-corner" /></template>
