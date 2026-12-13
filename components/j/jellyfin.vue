<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qiiu0v6sb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="qiiu0v6sb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:jellyfin" /></template>
