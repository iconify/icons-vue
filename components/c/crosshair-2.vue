<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/huqwm_9-t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="huqwm_9-t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:crosshair-2" /></template>
