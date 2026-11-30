<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/ji94rl0lw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ji94rl0lw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:react-hook-form-logo" /></template>
