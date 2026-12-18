<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pqhnoywqv.css';
import '../../css/b/bwl880mzl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pqhnoywqv"/><path class="bwl880mzl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:chevron-left-contrast" /></template>
