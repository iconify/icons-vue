<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bq78m3cov.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bq78m3cov"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:folder-star-corner" /></template>
