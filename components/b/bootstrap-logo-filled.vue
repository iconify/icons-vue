<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pfr3nebgf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pfr3nebgf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:bootstrap-logo-filled" /></template>
