<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jjxhe3bwd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jjxhe3bwd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:deno-deploy-logo-filled" /></template>
