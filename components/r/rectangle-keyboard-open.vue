<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r5cd0_w7v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r5cd0_w7v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rectangle-keyboard-open" /></template>
