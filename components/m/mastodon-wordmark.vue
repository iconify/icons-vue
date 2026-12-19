<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/igo1ubbkm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="igo1ubbkm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:mastodon-wordmark" /></template>
