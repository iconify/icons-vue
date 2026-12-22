<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bhq16cvzg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="bhq16cvzg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:rook-wordmark" /></template>
