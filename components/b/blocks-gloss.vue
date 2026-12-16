<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x7vmc2vfg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wm-k x7vmc2vfg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:blocks-gloss" /></template>
