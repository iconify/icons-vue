<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/si8gvtbda.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="si8gvtbda"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:dice-4" /></template>
