<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p47nlebir.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p47nlebir"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:person-dance" /></template>
