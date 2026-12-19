<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kh4pv9eim.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kh4pv9eim"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:plug-lightning" /></template>
