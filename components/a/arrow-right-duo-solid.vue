<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c7he-vw5g.css';
import '../../css/j/j09l09cyl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c7he-vw5g"/><path class="j09l09cyl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:arrow-right-duo-solid" /></template>
