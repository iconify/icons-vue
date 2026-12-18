<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r9o5lqgpd.css';
import '../../css/u/u2_jvcbjo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r9o5lqgpd"/><path class="u2_jvcbjo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:plus-duo-stroke" /></template>
