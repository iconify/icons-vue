<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b_gdbu8ii.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":12,"height":20};
const content = `<path clip-rule="evenodd" class="b_gdbu8ii"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:twingate-light" /></template>
