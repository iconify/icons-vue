<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c4x9jur0x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c4x9jur0x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg:offsec" /></template>
