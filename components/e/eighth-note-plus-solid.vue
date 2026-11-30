<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mrh-3bb0n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mrh-3bb0n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:eighth-note-plus-solid" /></template>
