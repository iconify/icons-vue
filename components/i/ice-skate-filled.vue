<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rjn4x-40w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="rjn4x-40w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:ice-skate-filled" /></template>
