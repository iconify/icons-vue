<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gr70k1bwd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gr70k1bwd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:github-copilot" /></template>
