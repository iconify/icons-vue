<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bj-g2rw-t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bj-g2rw-t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:ufo" /></template>
