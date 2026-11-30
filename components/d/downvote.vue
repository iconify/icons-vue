<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jl3psobkk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jl3psobkk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:downvote" /></template>
