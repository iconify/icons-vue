<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jkb6r_bie.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jkb6r_bie"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:woman" /></template>
