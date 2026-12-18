<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dybgbnb2o.css';
import '../../css/g/ghtlj_brh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dybgbnb2o"/><path class="ghtlj_brh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:pencil-edit-contrast" /></template>
