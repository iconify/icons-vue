<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z2bmihg2x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z2bmihg2x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:user-cog" /></template>
