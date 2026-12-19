<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q9q2k9buh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q9q2k9buh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-corner-chevron-left-right" /></template>
