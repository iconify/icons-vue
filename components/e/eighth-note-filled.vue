<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zsh6ccbqb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zsh6ccbqb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:eighth-note-filled" /></template>
