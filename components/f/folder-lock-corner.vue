<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h94-trbmr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h94-trbmr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:folder-lock-corner" /></template>
