<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jp_5p0b_u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jp_5p0b_u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:elixir-logo" /></template>
