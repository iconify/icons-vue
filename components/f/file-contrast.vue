<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vnv13ie2e.css';
import '../../css/y/yw4k30waf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vnv13ie2e"/><path class="yw4k30waf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:file-contrast" /></template>
