<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/goy4qubnr.css';
import '../../css/b/bk8o15b4j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="goy4qubnr"/><path class="bk8o15b4j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:shield-contrast" /></template>
