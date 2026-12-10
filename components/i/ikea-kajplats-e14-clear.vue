<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/atc0xibgq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="atc0xibgq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:ikea-kajplats-e14-clear" /></template>
