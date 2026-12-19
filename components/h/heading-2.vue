<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dik350bdd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dik350bdd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:heading-2" /></template>
