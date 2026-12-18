<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gew-8acxd.css';
import '../../css/b/butdacb5g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gew-8acxd"/><path class="butdacb5g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:plus-square-contrast" /></template>
