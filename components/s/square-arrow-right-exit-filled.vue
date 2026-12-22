<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cblfj7bft.css';
import '../../css/q/q3c6vq0bm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cblfj7bft"/><path class="q3c6vq0bm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:square-arrow-right-exit-filled" /></template>
