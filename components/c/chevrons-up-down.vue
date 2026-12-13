<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/to84i3cgw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="to84i3cgw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:chevrons-up-down" /></template>
