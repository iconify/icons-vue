<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cjai2lb-t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cjai2lb-t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:more-circle-bold" /></template>
