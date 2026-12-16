<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pa46g0bel.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pa46g0bel"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:wallet-minimal-gloss" /></template>
