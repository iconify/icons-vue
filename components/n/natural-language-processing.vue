<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bixrhob3o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bixrhob3o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:natural-language-processing" /></template>
