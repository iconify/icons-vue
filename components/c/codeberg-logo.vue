<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t7ji-dbaz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t7ji-dbaz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:codeberg-logo" /></template>
