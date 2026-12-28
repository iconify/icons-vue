<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rpwtn6ban.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rpwtn6ban"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:o2" /></template>
