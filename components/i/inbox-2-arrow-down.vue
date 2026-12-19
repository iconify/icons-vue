<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vjw_p2qjr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vjw_p2qjr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:inbox-2-arrow-down" /></template>
