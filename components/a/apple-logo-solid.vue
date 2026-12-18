<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ilbfrvekt.css';
import '../../css/u/u3ujv5bux.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ilbfrvekt"/><path class="u3ujv5bux"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:apple-logo-solid" /></template>
