<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i3wvj6b7w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="i3wvj6b7w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:sixteenth-notes-filled" /></template>
