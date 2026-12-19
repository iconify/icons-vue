<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/aowma5bxa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="aowma5bxa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:git-compare-arrows" /></template>
