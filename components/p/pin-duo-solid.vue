<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rl7wn-_jw.css';
import '../../css/d/d_rshxbra.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rl7wn-_jw"/><path class="d_rshxbra"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:pin-duo-solid" /></template>
