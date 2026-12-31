<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pgthz3ftb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="pgthz3ftb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:lazybackup-dark" /></template>
