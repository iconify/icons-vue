<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jnmzp0qys.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jnmzp0qys"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:readme-logo-filled" /></template>
