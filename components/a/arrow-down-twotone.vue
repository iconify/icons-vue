<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e0-o86q6r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e0-o86q6r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:arrow-down-twotone" /></template>
