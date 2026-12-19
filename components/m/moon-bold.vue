<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nlysmutyv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nlysmutyv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:moon-bold" /></template>
