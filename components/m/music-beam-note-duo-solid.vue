<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v5o5y-rat.css';
import '../../css/k/kj-x2pb9t.css';
import '../../css/w/wiu5jbp6q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v5o5y-rat"/><path class="kj-x2pb9t"/><path class="wiu5jbp6q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:music-beam-note-duo-solid" /></template>
