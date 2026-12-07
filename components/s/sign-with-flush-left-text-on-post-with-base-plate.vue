<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x4on7mnsi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="x4on7mnsi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:sign-with-flush-left-text-on-post-with-base-plate" /></template>
