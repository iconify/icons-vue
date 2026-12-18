<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/txb-v0b0l.css';
import '../../css/b/b8jddzv8o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="txb-v0b0l"/><path class="b8jddzv8o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:chevron-right-contrast" /></template>
