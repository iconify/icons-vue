<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vc2xj4a-o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vc2xj4a-o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:gamepad-controls" /></template>
