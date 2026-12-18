<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jsjk4qb8f.css';
import '../../css/b/b1x49zbdg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jsjk4qb8f"/><path class="b1x49zbdg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:user" /></template>
