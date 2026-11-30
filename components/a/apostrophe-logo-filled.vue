<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qw5-ff1mm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qw5-ff1mm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:apostrophe-logo-filled" /></template>
