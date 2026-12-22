<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p0vlxdb4b.css';
import '../../css/c/co2zcgbzq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p0vlxdb4b"/><path clip-rule="evenodd" class="co2zcgbzq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:chess-queen-filled" /></template>
