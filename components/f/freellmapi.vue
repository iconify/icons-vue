<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s_n3xpb7g.css';
import '../../css/v/v-153qb8a.css';
import '../../css/d/dq01ujb0h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="s_n3xpb7g"/><circle class="v-153qb8a"/><path class="dq01ujb0h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:freellmapi" /></template>
