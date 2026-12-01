<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k9lv3bckf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k9lv3bckf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:map-west-filled" /></template>
