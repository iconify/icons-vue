<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b038w0b2g.css';
import '../../css/j/j05sypg4g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b038w0b2g"/><path class="j05sypg4g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:speaker-on-contrast" /></template>
