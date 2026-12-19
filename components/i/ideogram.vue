<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/achlp6uun.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="achlp6uun"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg:ideogram" /></template>
