<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b7auaob-z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b7auaob-z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:dice-1" /></template>
