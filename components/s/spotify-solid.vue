<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qw6i6cbdk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="qw6i6cbdk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:spotify-solid" /></template>
