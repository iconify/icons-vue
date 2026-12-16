<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rt1wd4mtg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rt1wd4mtg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:mountain" /></template>
