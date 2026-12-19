<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gtk88zuaf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gtk88zuaf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:inbox-arrow-up" /></template>
