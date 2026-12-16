<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/odl6l4jby.css';
import '../../css/u/usqemoblp.css';
import '../../css/s/spl7-x-pm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="odl6l4jby wm-k"/><path class="usqemoblp wm-a"/><path class="spl7-x-pm wm-a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:shankh" /></template>
