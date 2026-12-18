<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b9jai66rx.css';
import '../../css/k/kl6y_kani.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b9jai66rx"/><path class="kl6y_kani"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:arrow-up-duo-stroke" /></template>
