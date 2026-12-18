<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c5qoc23bg.css';
import '../../css/n/n_yckwbel.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c5qoc23bg"/><path class="n_yckwbel"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:envelope-duo-solid" /></template>
