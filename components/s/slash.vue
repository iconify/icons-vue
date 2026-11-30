<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/smkn_l4lc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="smkn_l4lc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:slash" /></template>
