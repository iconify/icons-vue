<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lfz9kw67s.css';
import '../../css/j/j4ugrvbks.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lfz9kw67s"/><path class="j4ugrvbks"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:syringe-injection-contrast" /></template>
