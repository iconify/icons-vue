<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/apwdv_bao.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="apwdv_bao"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:apachehive-wordmark" /></template>
